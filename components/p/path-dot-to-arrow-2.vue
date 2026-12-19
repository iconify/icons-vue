<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gbmn0ilgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gbmn0ilgs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:path-dot-to-arrow-2" /></template>
