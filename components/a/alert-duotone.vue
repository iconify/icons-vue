<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g3t-uacww.css';
import '../../css/f/fxnzc9b-v.css';
import '../../css/k/kyegy4w7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g3t-uacww"/><path class="g3t-uacww"/><path class="fxnzc9b-v"/><path class="kyegy4w7z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alert-duotone" /></template>
