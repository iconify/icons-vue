<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h9so5-n-e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h9so5-n-e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:globe-stand-3" /></template>
