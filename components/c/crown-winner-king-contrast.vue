<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ygzg-r4zz.css';
import '../../css/u/uz50y2bke.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ygzg-r4zz"/><path class="uz50y2bke"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crown-winner-king-contrast" /></template>
