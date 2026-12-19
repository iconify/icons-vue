<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-s07u6gn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-s07u6gn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-compass" /></template>
