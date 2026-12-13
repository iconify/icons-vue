<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ufvs70pyi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ufvs70pyi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:jellyfin-wordmark" /></template>
