<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2r5wi0py.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="d2r5wi0py"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:target" /></template>
