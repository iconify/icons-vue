<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k3_tzugmu.css';
import '../../css/u/uqwnyhbyu.css';
import '../../css/n/nowrnsble.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="k3_tzugmu"/><path class="uqwnyhbyu"/><path class="nowrnsble"/><path class="uqwnyhbyu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-round-shield-duotone" /></template>
