<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r01t4gb1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r01t4gb1w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:transfer" /></template>
