<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/s/snacj4ekc.css';
import '../../css/i/im51ix9ig.css';
import '../../css/r/rdlr19b7p.css';
import '../../css/p/pqa8ifbmh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="snacj4ekc wm-shadow"/><path class="im51ix9ig wm-shadow"/><path class="rdlr19b7p"/><path class="pqa8ifbmh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:face-mask" /></template>
