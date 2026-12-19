<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i41lasbek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i41lasbek"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:vidicon" /></template>
