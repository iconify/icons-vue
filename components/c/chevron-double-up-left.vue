<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gr2huw02v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gr2huw02v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-up-left" /></template>
