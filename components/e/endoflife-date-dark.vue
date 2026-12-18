<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ls-elcb6p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ls-elcb6p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:endoflife-date-dark" /></template>
