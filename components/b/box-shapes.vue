<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x4uw7s4xf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x4uw7s4xf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:box-shapes" /></template>
