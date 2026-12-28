<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pbdhi2j9o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="pbdhi2j9o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:idno-dark" /></template>
