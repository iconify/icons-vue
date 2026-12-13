<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x_v7y1b_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="x_v7y1b_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-distribution-dark" /></template>
