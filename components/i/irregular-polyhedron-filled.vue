<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ys406ebli.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ys406ebli"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:irregular-polyhedron-filled" /></template>
