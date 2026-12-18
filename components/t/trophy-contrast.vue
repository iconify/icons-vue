<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gq4hdwb6b.css';
import '../../css/m/m0ypgzbmq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gq4hdwb6b"/><path class="m0ypgzbmq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:trophy-contrast" /></template>
