<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o68b90gwh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o68b90gwh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-blocks-vert" /></template>
