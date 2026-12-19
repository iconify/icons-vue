<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n2ncc6bjp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n2ncc6bjp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-star-corner" /></template>
