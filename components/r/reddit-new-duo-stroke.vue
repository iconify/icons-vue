<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vtu-qnpey.css';
import '../../css/b/b3w9vxphx.css';
import '../../css/d/dd9xpztvn.css';
import '../../css/v/vpb859b3p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vtu-qnpey"/><path class="b3w9vxphx"/><path class="dd9xpztvn"/><path class="vpb859b3p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:reddit-new-duo-stroke" /></template>
