<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/c/ca63y9bta.css';
import '../../css/e/e18oudbyv.css';
import '../../css/h/hpfm8loff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ca63y9bta"/><path class="e18oudbyv"/><path class="hpfm8loff"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:shuttlecock-duotone" /></template>
