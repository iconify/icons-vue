<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x4p6sdbkw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x4p6sdbkw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-popconfirm" /></template>
