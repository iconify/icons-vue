<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_9nq-c9h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_9nq-c9h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:printer" /></template>
