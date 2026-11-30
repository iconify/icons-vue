<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tp370bcfz.css';
import '../../css/c/c1qbr8b9j.css';
import '../../css/k/kyegy4w7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tp370bcfz"/><path class="tp370bcfz"/><path class="c1qbr8b9j"/><path class="kyegy4w7z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shield-question-duotone" /></template>
