<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3kajmbar.css';
import '../../css/p/pbze-1b8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u3kajmbar"/><path class="pbze-1b8y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:3d-object-cube-duo-stroke" /></template>
