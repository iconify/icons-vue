<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/ed9a8lxrw.css';
import '../../css/f/f59de05vm.css';
import '../../css/m/m91it7bsg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ed9a8lxrw"/><path class="f59de05vm"/><path class="m91it7bsg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-big-up-dash-filled" /></template>
