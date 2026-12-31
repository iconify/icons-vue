<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/izbtncb0t.css';
import '../../css/x/xp-_39bux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="izbtncb0t"/><path class="xp-_39bux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:netmedic" /></template>
