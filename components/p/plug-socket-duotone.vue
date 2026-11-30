<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/s/s2otp9flj.css';
import '../../css/p/p3ntj0cbi.css';
import '../../css/c/c438ceftc.css';
import '../../css/m/mlhk78k2d.css';
import '../../css/f/fhdqa3bka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="s2otp9flj"/><path class="p3ntj0cbi"/><path class="c438ceftc"/><path class="mlhk78k2d"/><path class="fhdqa3bka"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:plug-socket-duotone" /></template>
