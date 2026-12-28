<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w37bw-bot.css';
import '../../css/m/m6p817d7y.css';
import '../../css/o/o4kwxfbco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="w37bw-bot"/><path class="m6p817d7y"/><path class="o4kwxfbco"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:mr-1x1" /></template>
