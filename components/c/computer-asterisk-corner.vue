<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ktsst2bph.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ktsst2bph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-asterisk-corner" /></template>
