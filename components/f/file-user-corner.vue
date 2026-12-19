<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kpl9qacrv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kpl9qacrv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-user-corner" /></template>
