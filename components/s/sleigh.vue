<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t7-974blp.css';
import '../../css/l/lgp_gnssh.css';
import '../../css/s/s5gaiifhl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t7-974blp wm-k"/><path class="lgp_gnssh wm-k"/><path class="s5gaiifhl wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:sleigh" /></template>
