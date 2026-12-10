<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/av81_vreh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="av81_vreh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:farna-control-light" /></template>
