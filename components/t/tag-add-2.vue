<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/o/oc9a-bclh.css';
import '../../css/z/z76hktkhc.css';
import '../../css/k/kl8erbccn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="oc9a-bclh"/><path class="z76hktkhc"/><path class="kl8erbccn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:tag-add-2" /></template>
