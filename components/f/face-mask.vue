<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ix2s5bczc.css';
import '../../css/s/sowafqbmy.css';
import '../../css/p/pfme5vm0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ix2s5bczc wm-k"/><path class="sowafqbmy wm-k"/><path class="pfme5vm0v wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:face-mask" /></template>
