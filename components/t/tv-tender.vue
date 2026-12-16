<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t3dce1b6r.css';
import '../../css/h/h-_h5gbjg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="t3dce1b6r"/><path class="h-_h5gbjg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tv-tender" /></template>
