<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oapp5i-kp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oapp5i-kp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-check" /></template>
