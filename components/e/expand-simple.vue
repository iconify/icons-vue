<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ivv6dac4v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ivv6dac4v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-simple" /></template>
