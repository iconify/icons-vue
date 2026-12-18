<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fv2s7rpsh.css';
import '../../css/g/ghtlj_brh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fv2s7rpsh"/><path class="ghtlj_brh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit-swoosh-duo-stroke" /></template>
