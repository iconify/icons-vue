<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/g/g2kbqnuya.css';
import '../../css/n/nge5cfbll.css';
import '../../css/b/b0v5cf8qu.css';
import '../../css/s/sfryzzoev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="g2kbqnuya wm-deco"/><path class="nge5cfbll wm-deco"/><path class="b0v5cf8qu wm-k"/><path class="sfryzzoev wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:wallet-minimal-blueprint" /></template>
