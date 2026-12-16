<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r02hnzrzd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r02hnzrzd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:line-weight-solid" /></template>
