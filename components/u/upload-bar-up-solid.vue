<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wrcck2n3f.css';
import '../../css/t/tloh6rb2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wrcck2n3f"/><path class="tloh6rb2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-bar-up-solid" /></template>
