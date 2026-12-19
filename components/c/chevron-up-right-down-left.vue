<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zkg8-ntqt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zkg8-ntqt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-up-right-down-left" /></template>
