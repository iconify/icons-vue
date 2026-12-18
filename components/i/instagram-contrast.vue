<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tfrvldbui.css';
import '../../css/d/dvic_l6xm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tfrvldbui"/><path class="dvic_l6xm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:instagram-contrast" /></template>
