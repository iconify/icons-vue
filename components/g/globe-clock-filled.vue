<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fmej8cbue.css';
import '../../css/d/dm5hz-bhu.css';
import '../../css/s/sorjy7kbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fmej8cbue"/><path clip-rule="evenodd" class="dm5hz-bhu"/><path class="sorjy7kbs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:globe-clock-filled" /></template>
