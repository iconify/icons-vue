<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/igjvn5bqa.css';
import '../../css/x/xub7-9lrh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="igjvn5bqa"/><path class="xub7-9lrh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:x-com-contrast" /></template>
