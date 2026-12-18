<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t230j0b7a.css';
import '../../css/l/lqj-wtx2s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="t230j0b7a"/><path class="lqj-wtx2s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:nasdash" /></template>
