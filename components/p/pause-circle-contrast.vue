<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oy3iymb7t.css';
import '../../css/o/ogaorabxp.css';
import '../../css/s/smizohbhd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oy3iymb7t"/><path class="ogaorabxp"/><path class="smizohbhd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pause-circle-contrast" /></template>
