<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-390lb0n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-390lb0n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round-star" /></template>
