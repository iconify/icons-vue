<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sm7w4goyw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sm7w4goyw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:operation-manage" /></template>
