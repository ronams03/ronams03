# Full-Stack Systems Architect & 3D AI Swarm Ecosystem (Complete Codebase)

> **System Overview:** An interactive, spatial representation of full-stack engineering capabilities. Technologies are structured as **Planetary Hubs** within a unified orbital system, traversed by **autonomous 3D AI swarms** that simulate distributed data packets, microservice orchestration, and real-time inference pipelines.

---

## 1. Project Directory Structure

```text
fullstack-3d-swarm-portfolio/
├── package.json
├── tsconfig.json
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── styles.css
│   ├── data/
│   │   └── planetarySystem.ts
│   └── components/
│       ├── SpaceScene.tsx
│       ├── PlanetaryHub.tsx
│       ├── AISwarmField.tsx
│       └── HudOverlay.tsx
```

---

## 2. Dependencies (`package.json`)

```json
{
  "name": "fullstack-3d-swarm-ecosystem",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@react-three/drei": "^9.114.0",
    "@react-three/fiber": "^8.17.10",
    "@types/three": "^0.169.0",
    "lucide-react": "^0.453.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "three": "^0.169.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.11",
    "@types/react-dom": "^18.3.1",
    "@vitejs/plugin-react": "^4.3.2",
    "typescript": "^5.6.2",
    "vite": "^5.4.8"
  }
}
```

---

## 3. Planetary Domain Data (`src/data/planetarySystem.ts`)

Defines the five core engineering domains, orbital parameters, technology stacks, and anonymous architectural case studies.

```typescript
export interface CaseStudy {
  title: string;
  challenge: string;
  architecture: string;
  outcome: string;
}

export interface PlanetDomain {
  id: string;
  name: string;
  subtitle: string;
  color: string;
  emissive: string;
  radius: number;
  orbitRadius: number;
  orbitSpeed: number;
  initialAngle: number;
  hasRings?: boolean;
  technologies: string[];
  caseStudy: CaseStudy;
}

export const PLANETARY_DOMAINS: PlanetDomain[] = [
  {
    id: 'frontend-3d',
    name: 'Planet Terra-UI',
    subtitle: 'Frontend & Spatial 3D Systems',
    color: '#38bdf8',
    emissive: '#0284c7',
    radius: 1.5,
    orbitRadius: 9,
    orbitSpeed: 0.22,
    initialAngle: 0.4,
    hasRings: true,
    technologies: [
      'React 18',
      'Next.js',
      'TypeScript',
      'Three.js',
      'React Three Fiber',
      'WebGL / GLSL Shaders',
      'Tailwind CSS',
      'WebSockets'
    ],
    caseStudy: {
      title: 'High-Density Spatial Telemetry Dashboard',
      challenge: 'Rendering 50,000+ live telemetry nodes in-browser without main-thread frame drops.',
      architecture: 'WebWorker physics offloading + GPU-instanced meshes + custom GLSL shaders.',
      outcome: 'Sustained 60 FPS across desktop and mobile clients with sub-40ms UI latency.'
    }
  },
  {
    id: 'backend-core',
    name: 'Planet Nexus-Core',
    subtitle: 'Backend & Distributed APIs',
    color: '#34d399',
    emissive: '#059669',
    radius: 1.8,
    orbitRadius: 15,
    orbitSpeed: 0.16,
    initialAngle: 1.8,
    technologies: [
      'Node.js',
      'Go (Golang)',
      'Python (FastAPI)',
      'GraphQL',
      'gRPC',
      'REST',
      'Apache Kafka',
      'RabbitMQ'
    ],
    caseStudy: {
      title: 'Event-Driven Multi-Tenant Order Engine',
      challenge: 'Synchronizing real-time state across 14 microservices under burst traffic.',
      architecture: 'Go ingestion workers + Kafka event log + idempotent consumer groups.',
      outcome: 'Zero data loss at 18,000 events/sec with p99 response times under 65ms.'
    }
  },
  {
    id: 'data-vault',
    name: 'Planet Chronos-DB',
    subtitle: 'Data & Persistence Layer',
    color: '#fbbf24',
    emissive: '#d97706',
    radius: 1.6,
    orbitRadius: 21,
    orbitSpeed: 0.12,
    initialAngle: 3.2,
    hasRings: true,
    technologies: [
      'PostgreSQL',
      'TimescaleDB',
      'MongoDB',
      'Redis',
      'ClickHouse',
      'pgvector',
      'Qdrant',
      'Prisma / Drizzle'
    ],
    caseStudy: {
      title: 'Hybrid Relational & Vector Knowledge Store',
      challenge: 'Combining strict ACID transactional integrity with semantic similarity search.',
      architecture: 'Partitioned PostgreSQL with pgvector HNSW indexes + Redis read-through cache.',
      outcome: 'Reduced semantic retrieval latency by 74% while maintaining full transactional auditability.'
    }
  },
  {
    id: 'cloud-infra',
    name: 'Planet Aether-Ops',
    subtitle: 'Cloud & Infrastructure Automation',
    color: '#a78bfa',
    emissive: '#7c3aed',
    radius: 1.7,
    orbitRadius: 27,
    orbitSpeed: 0.09,
    initialAngle: 4.7,
    technologies: [
      'Docker',
      'Kubernetes',
      'Terraform',
      'AWS / GCP',
      'GitHub Actions',
      'Prometheus',
      'Grafana',
      'OpenTelemetry'
    ],
    caseStudy: {
      title: 'Zero-Downtime Multi-Region Deployment Mesh',
      challenge: 'Eliminating deployment windows and regional single points of failure.',
      architecture: 'Terraform-provisioned Kubernetes clusters + automated canary rollouts + OpenTelemetry tracing.',
      outcome: 'Achieved 99.99% uptime and reduced deployment lead time from hours to 6 minutes.'
    }
  },
  {
    id: 'ai-swarm',
    name: 'Planet Synapsis-AI',
    subtitle: 'AI Systems & Autonomous Agents',
    color: '#fb7185',
    emissive: '#e11d48',
    radius: 1.9,
    orbitRadius: 34,
    orbitSpeed: 0.06,
    initialAngle: 5.8,
    hasRings: true,
    technologies: [
      'PyTorch',
      'ONNX Runtime',
      'Multi-Agent Orchestration',
      'RAG Pipelines',
      'LangGraph',
      'Vector Embeddings',
      'Boids / Swarm Intelligence',
      'Streaming LLM APIs'
    ],
    caseStudy: {
      title: 'Autonomous Swarm Triage & Anomaly Pipeline',
      challenge: 'Detecting and classifying cascading system anomalies across noisy log streams.',
      architecture: 'Lightweight worker agents for local clustering + central LLM synthesis orchestrator.',
      outcome: 'Cut mean-time-to-detection (MTTD) by 82% with automated root-cause summaries.'
    }
  }
];
```

---

## 4. 3D AI Swarm Engine (`src/components/AISwarmField.tsx`)

Implements an instanced WebGL particle swarm governed by **Craig Reynolds Boids** (Separation, Alignment, Cohesion), **Tangential Orbital Gravity** toward active planets, and **Planetary Surface Repulsion**.

```tsx
import React, { useMemo, useRef } from 'react';
import * as THREE from 'three';
import { useFrame } from '@react-three/fiber';

export interface PlanetAttractor {
  id: string;
  position: THREE.Vector3;
  mass: number;
  radius: number;
}

interface AISwarmFieldProps {
  count?: number;
  planetsRef: React.MutableRefObject<PlanetAttractor[]>;
  selectedPlanetId: string | null;
}

interface BoidAgent {
  position: THREE.Vector3;
  velocity: THREE.Vector3;
  acceleration: THREE.Vector3;
  maxSpeed: number;
  maxForce: number;
  assignedPlanetIdx: number;
}

export const AISwarmField: React.FC<AISwarmFieldProps> = ({
  count = 450,
  planetsRef,
  selectedPlanetId,
}) => {
  const meshRef = useRef<THREE.InstancedMesh>(null);
  const dummy = useMemo(() => new THREE.Object3D(), []);
  const colorHelper = useMemo(() => new THREE.Color(), []);

  // Reusable scratch vectors to prevent GC spikes inside useFrame
  const scratch = useMemo(
    () => ({
      sep: new THREE.Vector3(),
      ali: new THREE.Vector3(),
      coh: new THREE.Vector3(),
      diff: new THREE.Vector3(),
      toPlanet: new THREE.Vector3(),
      tangent: new THREE.Vector3(),
      up: new THREE.Vector3(0, 1, 0),
      targetVel: new THREE.Vector3(),
      steer: new THREE.Vector3(),
    }),
    []
  );

  // Initialize autonomous AI swarm agents
  const agents = useMemo<BoidAgent[]>(() => {
    const list: BoidAgent[] = [];
    for (let i = 0; i < count; i++) {
      const angle = Math.random() * Math.PI * 2;
      const dist = 10 + Math.random() * 26;
      const yOffset = (Math.random() - 0.5) * 8;

      list.push({
        position: new THREE.Vector3(
          Math.cos(angle) * dist,
          yOffset,
          Math.sin(angle) * dist
        ),
        velocity: new THREE.Vector3(
          -Math.sin(angle) * 4,
          (Math.random() - 0.5) * 1.5,
          Math.cos(angle) * 4
        ),
        acceleration: new THREE.Vector3(),
        maxSpeed: 5.5 + Math.random() * 2.5,
        maxForce: 0.14 + Math.random() * 0.06,
        assignedPlanetIdx: i % 5,
      });
    }
    return list;
  }, [count]);

  useFrame((_, delta) => {
    const mesh = meshRef.current;
    const planets = planetsRef.current;
    if (!mesh || planets.length === 0) return;

    const dt = Math.min(delta, 0.05);
    const neighborDist = 3.2;
    const desiredSep = 1.15;

    for (let i = 0; i < count; i++) {
      const boid = agents[i];
      boid.acceleration.set(0, 0, 0);

      const { sep, ali, coh, diff, toPlanet, tangent, up, targetVel, steer } = scratch;
      sep.set(0, 0, 0);
      ali.set(0, 0, 0);
      coh.set(0, 0, 0);

      let sepCount = 0;
      let neighborCount = 0;

      // 1. Local Boids Flocking (Sample stride for O(N) real-time performance)
      const stride = count > 300 ? 2 : 1;
      for (let j = i % stride; j < count; j += stride) {
        if (i === j) continue;
        const other = agents[j];
        const d = boid.position.distanceTo(other.position);

        if (d > 0 && d < neighborDist) {
          ali.add(other.velocity);
          coh.add(other.position);
          neighborCount++;

          if (d < desiredSep) {
            diff.subVectors(boid.position, other.position).normalize().divideScalar(d);
            sep.add(diff);
            sepCount++;
          }
        }
      }

      if (sepCount > 0) {
        sep.divideScalar(sepCount).setLength(boid.maxSpeed).sub(boid.velocity).clampLength(0, boid.maxForce * 1.6);
        boid.acceleration.add(sep);
      }

      if (neighborCount > 0) {
        ali.divideScalar(neighborCount).setLength(boid.maxSpeed).sub(boid.velocity).clampLength(0, boid.maxForce);
        boid.acceleration.add(ali);

        coh.divideScalar(neighborCount).sub(boid.position).setLength(boid.maxSpeed).sub(boid.velocity).clampLength(0, boid.maxForce * 0.85);
        boid.acceleration.add(coh);
      }

      // 2. Planetary Orbital Gravity & Focus Swarming
      let targetIdx = boid.assignedPlanetIdx % planets.length;
      if (selectedPlanetId) {
        const focusedIdx = planets.findIndex((p) => p.id === selectedPlanetId);
        // 70% of the swarm converges on the inspected planet; 30% keeps patrolling the system
        if (focusedIdx !== -1 && i % 10 < 7) {
          targetIdx = focusedIdx;
        }
      }

      const targetPlanet = planets[targetIdx];
      toPlanet.subVectors(targetPlanet.position, boid.position);
      const distToPlanet = toPlanet.length();

      if (distToPlanet > 0.01) {
        // Tangential orbital vector around planetary Y-axis
        tangent.crossVectors(up, toPlanet).normalize();

        // Radial pull toward orbital shell (planet.radius + 1.8)
        const idealOrbit = targetPlanet.radius + 1.8;
        const radialError = distToPlanet - idealOrbit;
        toPlanet.normalize().multiplyScalar(radialError * 0.45);

        targetVel.copy(tangent).multiplyScalar(boid.maxSpeed * 0.85).add(toPlanet);
        steer.subVectors(targetVel, boid.velocity).clampLength(0, boid.maxForce * 1.3);
        boid.acceleration.add(steer);
      }

      // 3. Collision Avoidance for All Planets
      for (let p = 0; p < planets.length; p++) {
        const planet = planets[p];
        const minSafeDist = planet.radius + 0.9;
        const dPlanet = boid.position.distanceTo(planet.position);

        if (dPlanet < minSafeDist && dPlanet > 0.001) {
          diff
            .subVectors(boid.position, planet.position)
            .normalize()
            .multiplyScalar((minSafeDist - dPlanet) * 2.5);
          boid.acceleration.add(diff);
        }
      }

      // 4. Integrate Kinematics
      boid.velocity.addScaledVector(boid.acceleration, dt * 60);
      boid.velocity.clampLength(1.5, boid.maxSpeed);
      boid.position.addScaledVector(boid.velocity, dt);

      // Keep swarm near the ecliptic plane
      boid.position.y *= 0.992;

      // 5. Update Instanced Matrix & Dynamic Color
      dummy.position.copy(boid.position);
      targetVel.copy(boid.position).add(boid.velocity);
      dummy.lookAt(targetVel);

      // Slight elongation based on velocity
      const speedRatio = boid.velocity.length() / boid.maxSpeed;
      dummy.scale.set(0.85, 0.85, 0.8 + speedRatio * 0.9);
      dummy.updateMatrix();
      mesh.setMatrixAt(i, dummy.matrix);

      // Color shifts toward cyan/magenta with speed
      colorHelper.setHSL(0.52 + speedRatio * 0.35, 0.9, 0.6);
      mesh.setColorAt(i, colorHelper);
    }

    mesh.instanceMatrix.needsUpdate = true;
    if (mesh.instanceColor) mesh.instanceColor.needsUpdate = true;
  });

  return (
    <instancedMesh ref={meshRef} args={[undefined, undefined, count]}>
      <coneGeometry args={[0.1, 0.38, 5]} />
      <meshStandardMaterial
        toneMapped={false}
        emissive="#38bdf8"
        emissiveIntensity={1.4}
        roughness={0.2}
      />
    </instancedMesh>
  );
};
```

---

## 5. Planetary Hub & Orbital Ring (`src/components/PlanetaryHub.tsx`)

Renders each technology planet, its orbital path ring, interactive hover/selection halo, and floating label.

```tsx
import React, { useRef, useState } from 'react';
import * as THREE from 'three';
import { useFrame } from '@react-three/fiber';
import { Html, Ring } from '@react-three/drei';
import { PlanetDomain } from '../data/planetarySystem';
import { PlanetAttractor } from './AISwarmField';

interface PlanetaryHubProps {
  domain: PlanetDomain;
  index: number;
  planetsRef: React.MutableRefObject<PlanetAttractor[]>;
  isSelected: boolean;
  onSelect: (domain: PlanetDomain) => void;
}

export const PlanetaryHub: React.FC<PlanetaryHubProps> = ({
  domain,
  index,
  planetsRef,
  isSelected,
  onSelect,
}) => {
  const groupRef = useRef<THREE.Group>(null);
  const meshRef = useRef<THREE.Mesh>(null);
  const [hovered, setHovered] = useState(false);

  useFrame(({ clock }) => {
    const t = clock.getElapsedTime();
    const angle = domain.initialAngle + t * domain.orbitSpeed;
    const x = Math.cos(angle) * domain.orbitRadius;
    const z = Math.sin(angle) * domain.orbitRadius;

    if (groupRef.current) {
      groupRef.current.position.set(x, 0, z);
    }

    if (meshRef.current) {
      meshRef.current.rotation.y += 0.008;
    }

    // Sync live world coordinates to the AI swarm attractor array
    if (planetsRef.current[index]) {
      planetsRef.current[index].position.set(x, 0, z);
    }
  });

  return (
    <>
      {/* Static Ecliptic Orbit Path */}
      <Ring
        args={[domain.orbitRadius - 0.04, domain.orbitRadius + 0.04, 128]}
        rotation={[-Math.PI / 2, 0, 0]}
      >
        <meshBasicMaterial
          color={isSelected ? domain.color : '#334155'}
          transparent
          opacity={isSelected ? 0.65 : 0.25}
          side={THREE.DoubleSide}
        />
      </Ring>

      {/* Moving Planet Group */}
      <group ref={groupRef}>
        <mesh
          ref={meshRef}
          onClick={(e) => {
            e.stopPropagation();
            onSelect(domain);
          }}
          onPointerOver={(e) => {
            e.stopPropagation();
            setHovered(true);
            document.body.style.cursor = 'pointer';
          }}
          onPointerOut={() => {
            setHovered(false);
            document.body.style.cursor = 'auto';
          }}
          scale={hovered || isSelected ? 1.12 : 1}
        >
          <sphereGeometry args={[domain.radius, 48, 48]} />
          <meshStandardMaterial
            color={domain.color}
            emissive={domain.emissive}
            emissiveIntensity={isSelected ? 0.95 : hovered ? 0.65 : 0.35}
            roughness={0.35}
            metalness={0.2}
          />
        </mesh>

        {/* Optional Planetary Ring */}
        {domain.hasRings && (
          <Ring
            args={[domain.radius * 1.4, domain.radius * 1.95, 64]}
            rotation={[Math.PI / 3, 0.2, 0]}
          >
            <meshStandardMaterial
              color={domain.color}
              transparent
              opacity={0.35}
              side={THREE.DoubleSide}
            />
          </Ring>
        )}

        {/* Selection Wireframe Halo */}
        {isSelected && (
          <mesh>
            <sphereGeometry args={[domain.radius * 1.25, 24, 24]} />
            <meshBasicMaterial color={domain.color} wireframe transparent opacity={0.25} />
          </mesh>
        )}

        {/* Floating Spatial Label */}
        <Html position={[0, domain.radius + 0.85, 0]} center distanceFactor={28}>
          <button
            onClick={() => onSelect(domain)}
            className={`px-3 py-1 rounded-full text-xs font-mono tracking-wider whitespace-nowrap transition-all border backdrop-blur-md ${
              isSelected
                ? 'bg-slate-900/90 text-white border-sky-400 shadow-lg shadow-sky-500/20'
                : 'bg-slate-950/70 text-slate-200 border-slate-700/70 hover:border-slate-400'
            }`}
          >
            {domain.name}
          </button>
        </Html>
      </group>
    </>
  );
};
```

---

## 6. Main 3D Canvas & Central Core (`src/components/SpaceScene.tsx`)

Combines the central **Full-Stack Core Star**, ambient starfield, orbital lighting, camera controls, planetary hubs, and the AI swarm.

```tsx
import React, { useRef } from 'react';
import * as THREE from 'three';
import { Canvas, useFrame } from '@react-three/fiber';
import { OrbitControls, Stars, Sparkles } from '@react-three/drei';
import { PLANETARY_DOMAINS, PlanetDomain } from '../data/planetarySystem';
import { PlanetaryHub } from './PlanetaryHub';
import { AISwarmField, PlanetAttractor } from './AISwarmField';

interface SpaceSceneProps {
  selectedPlanet: PlanetDomain | null;
  onSelectPlanet: (planet: PlanetDomain | null) => void;
}

const CentralCoreStar: React.FC = () => {
  const coreRef = useRef<THREE.Mesh>(null);

  useFrame(({ clock }) => {
    if (coreRef.current) {
      coreRef.current.rotation.y = clock.getElapsedTime() * 0.25;
      coreRef.current.rotation.z = clock.getElapsedTime() * 0.1;
    }
  });

  return (
    <group>
      {/* Core Mesh */}
      <mesh ref={coreRef}>
        <icosahedronGeometry args={[3.2, 3]} />
        <meshStandardMaterial
          color="#f8fafc"
          emissive="#38bdf8"
          emissiveIntensity={1.6}
          wireframe
        />
      </mesh>
      {/* Inner Plasma Sphere */}
      <mesh>
        <sphereGeometry args={[2.6, 32, 32]} />
        <meshBasicMaterial color="#0ea5e9" transparent opacity={0.45} />
      </mesh>
      <pointLight intensity={120} distance={120} decay={1.5} color="#e0f2fe" />
    </group>
  );
};

export const SpaceScene: React.FC<SpaceSceneProps> = ({
  selectedPlanet,
  onSelectPlanet,
}) => {
  // Initialize shared mutable array for zero-overhead physics syncing
  const planetsRef = useRef<PlanetAttractor[]>(
    PLANETARY_DOMAINS.map((d) => ({
      id: d.id,
      position: new THREE.Vector3(
        Math.cos(d.initialAngle) * d.orbitRadius,
        0,
        Math.sin(d.initialAngle) * d.orbitRadius
      ),
      mass: d.radius * 10,
      radius: d.radius,
    }))
  );

  return (
    <Canvas
      camera={{ position: [0, 26, 46], fov: 48 }}
      onPointerMissed={() => onSelectPlanet(null)}
      className="w-full h-full bg-slate-950"
    >
      <color attach="background" args={['#020617']} />
      <fog attach="fog" args={['#020617', 55, 130]} />

      <ambientLight intensity={0.35} />
      <Stars radius={90} depth={50} count={4000} factor={4} saturation={0} fade speed={0.6} />
      <Sparkles count={150} scale={60} size={2} speed={0.3} opacity={0.35} color="#7dd3fc" />

      <CentralCoreStar />

      {PLANETARY_DOMAINS.map((domain, idx) => (
        <PlanetaryHub
          key={domain.id}
          domain={domain}
          index={idx}
          planetsRef={planetsRef}
          isSelected={selectedPlanet?.id === domain.id}
          onSelect={(planet) => onSelectPlanet(planet)}
        />
      ))}

      <AISwarmField
        count={480}
        planetsRef={planetsRef}
        selectedPlanetId={selectedPlanet?.id ?? null}
      />

      <OrbitControls
        enablePan={true}
        enableZoom={true}
        minDistance={10}
        maxDistance={85}
        maxPolarAngle={Math.PI / 2.05}
      />
    </Canvas>
  );
};
```

---

## 7. Anonymous HUD & Inspector Overlay (`src/components/HudOverlay.tsx`)

Displays the anonymous full-stack architect header, planet quick-navigation bar, and slide-over technical dossier when a planet is inspected.

```tsx
import React from 'react';
import { PLANETARY_DOMAINS, PlanetDomain } from '../data/planetarySystem';
import { Layers, Cpu, X, Activity } from 'lucide-react';

interface HudOverlayProps {
  selectedPlanet: PlanetDomain | null;
  onSelectPlanet: (planet: PlanetDomain | null) => void;
}

export const HudOverlay: React.FC<HudOverlayProps> = ({
  selectedPlanet,
  onSelectPlanet,
}) => {
  return (
    <div className="pointer-events-none fixed inset-0 flex flex-col justify-between p-6 text-slate-100 font-sans">
      {/* Top Anonymous Identity Bar */}
      <header className="flex flex-wrap items-start justify-between gap-4">
        <div className="pointer-events-auto bg-slate-950/75 backdrop-blur-md border border-slate-800 rounded-xl p-4 max-w-md">
          <div className="flex items-center gap-2 text-sky-400 text-xs font-mono uppercase tracking-widest mb-1">
            <Activity className="w-4 h-4" />
            <span>Autonomous Systems Architecture</span>
          </div>
          <h1 className="text-xl font-bold tracking-tight text-white">
            Full-Stack Systems &amp; AI Swarm Engineer
          </h1>
          <p className="text-xs text-slate-400 mt-1 leading-relaxed">
            End-to-end distributed systems, real-time WebGL interfaces, and multi-agent AI orchestration. Select any planetary hub to inspect stack capabilities and swarm convergence.
          </p>
        </div>

        {/* Swarm Telemetry Pill */}
        <div className="bg-slate-950/75 backdrop-blur-md border border-slate-800 rounded-xl px-4 py-3 text-xs font-mono text-slate-300">
          <div className="flex items-center gap-2">
            <span className="h-2 w-2 rounded-full bg-emerald-400 animate-pulse" />
            <span>SWARM AGENTS: 480 ACTIVE</span>
          </div>
          <div className="text-slate-500 mt-1">
            MODE: {selectedPlanet ? `CONVERGING -> ${selectedPlanet.name.toUpperCase()}` : 'ORBITAL PATROL'}
          </div>
        </div>
      </header>

      {/* Right Slide-Over Dossier for Selected Planet */}
      {selectedPlanet && (
        <aside className="pointer-events-auto self-end my-auto w-full max-w-md bg-slate-950/85 backdrop-blur-xl border border-slate-700/80 rounded-2xl p-6 shadow-2xl transition-all">
          <div className="flex items-start justify-between gap-4 border-b border-slate-800 pb-4">
            <div>
              <span
                className="text-xs font-mono uppercase tracking-widest"
                style={{ color: selectedPlanet.color }}
              >
                {selectedPlanet.subtitle}
              </span>
              <h2 className="text-2xl font-bold text-white mt-0.5">
                {selectedPlanet.name}
              </h2>
            </div>
            <button
              onClick={() => onSelectPlanet(null)}
              className="p-1.5 rounded-lg bg-slate-900 text-slate-400 hover:text-white hover:bg-slate-800 transition"
              aria-label="Close panel"
            >
              <X className="w-5 h-5" />
            </button>
          </div>

          {/* Core Technologies */}
          <div className="mt-5">
            <div className="flex items-center gap-2 text-xs font-mono uppercase tracking-wider text-slate-400 mb-2.5">
              <Layers className="w-3.5 h-3.5 text-sky-400" />
              <span>Core Stack &amp; Tooling</span>
            </div>
            <div className="flex flex-wrap gap-2">
              {selectedPlanet.technologies.map((tech) => (
                <span
                  key={tech}
                  className="px-2.5 py-1 text-xs font-mono rounded-md bg-slate-900 border border-slate-700/80 text-slate-200"
                >
                  {tech}
                </span>
              ))}
            </div>
          </div>

          {/* Anonymous Case Study */}
          <div className="mt-6 bg-slate-900/70 border border-slate-800 rounded-xl p-4">
            <div className="flex items-center gap-2 text-xs font-mono uppercase tracking-wider text-emerald-400 mb-2">
              <Cpu className="w-3.5 h-3.5" />
              <span>System Case Study</span>
            </div>
            <h3 className="text-sm font-semibold text-white">
              {selectedPlanet.caseStudy.title}
            </h3>
            <dl className="mt-3 space-y-2 text-xs text-slate-300">
              <div>
                <dt className="font-mono text-slate-500 uppercase">Challenge</dt>
                <dd>{selectedPlanet.caseStudy.challenge}</dd>
              </div>
              <div>
                <dt className="font-mono text-slate-500 uppercase">Architecture</dt>
                <dd>{selectedPlanet.caseStudy.architecture}</dd>
              </div>
              <div>
                <dt className="font-mono text-slate-500 uppercase">Measured Impact</dt>
                <dd className="text-emerald-300 font-medium">
                  {selectedPlanet.caseStudy.outcome}
                </dd>
              </div>
            </dl>
          </div>
        </aside>
      )}

      {/* Bottom Planetary Navigation Bar */}
      <nav className="pointer-events-auto flex flex-wrap items-center justify-center gap-2">
        {PLANETARY_DOMAINS.map((planet) => {
          const active = selectedPlanet?.id === planet.id;
          return (
            <button
              key={planet.id}
              onClick={() => onSelectPlanet(active ? null : planet)}
              className={`px-3.5 py-2 rounded-xl text-xs font-mono transition-all border backdrop-blur-md flex items-center gap-2 ${
                active
                  ? 'bg-slate-900 text-white border-sky-400 shadow-lg shadow-sky-500/20'
                  : 'bg-slate-950/75 text-slate-300 border-slate-800 hover:border-slate-600'
              }`}
            >
              <span
                className="w-2.5 h-2.5 rounded-full"
                style={{ backgroundColor: planet.color }}
              />
              <span>{planet.name}</span>
            </button>
          );
        })}
      </nav>
    </div>
  );
};
```

---

## 8. Root Application Entry (`src/App.tsx` & `src/main.tsx`)

### `src/App.tsx`
```tsx
import React, { useState } from 'react';
import { SpaceScene } from './components/SpaceScene';
import { HudOverlay } from './components/HudOverlay';
import { PlanetDomain } from './data/planetarySystem';

export function App() {
  const [selectedPlanet, setSelectedPlanet] = useState<PlanetDomain | null>(null);

  return (
    <main className="relative w-screen h-screen overflow-hidden bg-slate-950">
      <SpaceScene
        selectedPlanet={selectedPlanet}
        onSelectPlanet={setSelectedPlanet}
      />
      <HudOverlay
        selectedPlanet={selectedPlanet}
        onSelectPlanet={setSelectedPlanet}
      />
    </main>
  );
}

export default App;
```

### `src/main.tsx`
```tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './styles.css';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### `src/styles.css`
```css
@import "tailwindcss";

html,
body,
#root {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background-color: #020617;
}
```
