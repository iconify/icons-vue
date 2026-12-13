<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/djihiro7w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="djihiro7w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-xray-light" /></template>
