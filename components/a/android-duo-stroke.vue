<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afswlmpfc.css';
import '../../css/n/n123_-b-i.css';
import '../../css/u/u7vpg2w6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="afswlmpfc"/><path class="n123_-b-i"/><path class="u7vpg2w6h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:android-duo-stroke" /></template>
