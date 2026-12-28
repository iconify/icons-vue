<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tyunv7bdc.css';
import '../../css/l/lzr3hgbsf.css';
import '../../css/q/q0poamb9n.css';
import '../../css/n/nio-e2vee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="tyunv7bdc"/><path class="lzr3hgbsf"/><path class="q0poamb9n"/><path class="nio-e2vee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:duplicacy-exporter" /></template>
