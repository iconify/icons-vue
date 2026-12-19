<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fj5n-1b7o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fj5n-1b7o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-asterisk" /></template>
