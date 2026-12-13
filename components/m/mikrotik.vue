<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sxhv6ibpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="sxhv6ibpa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:mikrotik" /></template>
