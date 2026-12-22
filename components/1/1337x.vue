<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m518f8g-c.css';
import '../../css/s/s2ym6w18u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="m518f8g-c"/><path class="s2ym6w18u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:1337x" /></template>
