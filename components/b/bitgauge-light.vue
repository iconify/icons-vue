<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kyofsv9fb.css';
import '../../css/j/jqa_6fb5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="kyofsv9fb"/><path class="jqa_6fb5k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:bitgauge-light" /></template>
