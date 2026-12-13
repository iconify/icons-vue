<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/re_nl42ot.css';
import '../../css/n/nkdme90hv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="re_nl42ot"/><path class="nkdme90hv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:run-ai-dark" /></template>
