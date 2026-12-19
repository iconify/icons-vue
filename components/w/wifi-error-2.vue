<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rkhh3rbem.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rkhh3rbem"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wifi-error-2" /></template>
