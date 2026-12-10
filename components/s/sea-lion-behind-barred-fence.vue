<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/civ-gcbcv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="civ-gcbcv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sea-lion-behind-barred-fence" /></template>
