<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dfx1b9bat.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dfx1b9bat"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:floppy-disk" /></template>
