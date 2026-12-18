<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wfr-_wf8r.css';
import '../../css/k/k9z2c7b1h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wfr-_wf8r"/><path class="k9z2c7b1h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:phone-duo-stroke" /></template>
