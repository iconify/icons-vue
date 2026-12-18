<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a6iglpzow.css';
import '../../css/t/tloh6rb2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a6iglpzow"/><path class="tloh6rb2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-bar-down-solid" /></template>
