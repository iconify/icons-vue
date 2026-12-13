<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yc7w1ibog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="yc7w1ibog"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-advanced-security-dark" /></template>
