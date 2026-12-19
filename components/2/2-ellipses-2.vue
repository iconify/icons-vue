<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gktrfcbop.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gktrfcbop"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-ellipses-2" /></template>
