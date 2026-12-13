<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ik8h4bcpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ik8h4bcpv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:eaved-gabled-building-with-door-above-water" /></template>
