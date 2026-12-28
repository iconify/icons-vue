<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/whevad3pn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="whevad3pn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:logshed-light" /></template>
