<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/blavdtbzt.css';
import '../../css/i/i0tkhmkwi.css';
import '../../css/t/tuzxrac2s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="blavdtbzt"/><path class="i0tkhmkwi"/><path class="tuzxrac2s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:nr-1x1" /></template>
