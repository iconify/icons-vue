<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g5yevhbzo.css';
import '../../css/c/cjsg0ab2y.css';
import '../../css/o/ouojyg6nt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g5yevhbzo"/><path class="cjsg0ab2y"/><path class="ouojyg6nt"/><path class="g5yevhbzo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:laptop-check-duotone" /></template>
