<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r64t3mshm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r64t3mshm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-attachment-corner" /></template>
