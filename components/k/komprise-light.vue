<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wc6xrhh7d.css';
import '../../css/b/bvuicll2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="wc6xrhh7d"/><path class="bvuicll2u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:komprise-light" /></template>
