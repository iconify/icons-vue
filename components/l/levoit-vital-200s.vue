<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tt2sb6bju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tt2sb6bju"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:levoit-vital-200s" /></template>
