<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l9_9r6i5n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l9_9r6i5n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-user" /></template>
