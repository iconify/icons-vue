<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cah7i9bhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cah7i9bhk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-forward-slash" /></template>
