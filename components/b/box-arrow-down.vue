<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b3_mgt-8p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b3_mgt-8p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-arrow-down" /></template>
