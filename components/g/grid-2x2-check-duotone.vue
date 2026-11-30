<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qmxzxmb5e.css';
import '../../css/v/vlc021b-v.css';
import '../../css/l/l1f8f8wpk.css';
import '../../css/q/ql9w4rbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qmxzxmb5e"/><path class="vlc021b-v"/><path class="l1f8f8wpk"/><path class="ql9w4rbqj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:grid-2x2-check-duotone" /></template>
