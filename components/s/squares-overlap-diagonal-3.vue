<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w-jzracjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-jzracjr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:squares-overlap-diagonal-3" /></template>
