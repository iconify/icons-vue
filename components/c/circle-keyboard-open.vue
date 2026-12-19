<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pjywwfbfn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pjywwfbfn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-keyboard-open" /></template>
