<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/auzt-2bkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="auzt-2bkq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:axis-3d-xy" /></template>
