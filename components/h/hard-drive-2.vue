<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c_x8gdzbv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c_x8gdzbv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hard-drive-2" /></template>
