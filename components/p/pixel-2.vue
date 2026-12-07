<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z-5-_2-qw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="z-5-_2-qw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-2" /></template>
