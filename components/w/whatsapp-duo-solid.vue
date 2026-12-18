<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l0gvh2bft.css';
import '../../css/c/cuipfccnq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l0gvh2bft"/><path class="cuipfccnq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:whatsapp-duo-solid" /></template>
