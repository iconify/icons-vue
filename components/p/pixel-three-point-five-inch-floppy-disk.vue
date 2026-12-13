<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u_rmp6ypz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="u_rmp6ypz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-three-point-five-inch-floppy-disk" /></template>
