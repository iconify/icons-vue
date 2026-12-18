<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvgwaacay.css';
import '../../css/s/szk_8nmlc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvgwaacay"/><path class="szk_8nmlc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:envelope-solid" /></template>
