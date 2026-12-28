<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c6e3-5bus.css';
import '../../css/f/f8yvg6fch.css';
import '../../css/g/g8mz2db_z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="c6e3-5bus"/><path class="f8yvg6fch"/><path class="g8mz2db_z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:lu-1x1" /></template>
