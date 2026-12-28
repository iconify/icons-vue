<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xyob15ncd.css';
import '../../css/w/wlaz_3oqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="xyob15ncd"/><path class="wlaz_3oqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:freellmapi-dark" /></template>
