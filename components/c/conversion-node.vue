<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dus-clbvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dus-clbvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:conversion-node" /></template>
