<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vgfnrcc8l.css';
import '../../css/o/ol6en6bim.css';
import '../../css/x/xjsfynbtp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="vgfnrcc8l"/><path class="ol6en6bim"/><path transform="matrix(.96688 0 0 .96774 -24.2 -6.3)" class="xjsfynbtp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:aq-4x3" /></template>
