<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/heizs3bvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="heizs3bvq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mantine-logo-filled" /></template>
