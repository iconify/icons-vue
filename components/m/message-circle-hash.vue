<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/spdbdybsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="spdbdybsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-hash" /></template>
