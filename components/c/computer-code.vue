<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/utjl2s5os.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="utjl2s5os"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-code" /></template>
