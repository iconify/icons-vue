<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tp370bcfz.css';
import '../../css/m/m6nkjhiin.css';
import '../../css/p/p3sbm7fxg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tp370bcfz"/><path class="m6nkjhiin"/><path class="tp370bcfz"/><path class="p3sbm7fxg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shield-keyhole-duotone" /></template>
