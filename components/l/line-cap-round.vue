<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nys5aorne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nys5aorne"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-cap-round" /></template>
