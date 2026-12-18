<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k8kfeqx8o.css';
import '../../css/e/ebooc3buu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k8kfeqx8o"/><path clip-rule="evenodd" class="ebooc3buu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-duo-solid" /></template>
