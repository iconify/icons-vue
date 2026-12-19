<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/urc26bbgv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="urc26bbgv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-simple" /></template>
