<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/m/mzck7hwnn.css';
import '../../css/r/rnlxe_b0i.css';
import '../../css/b/b9fflfb2p.css';
import '../../css/o/ozfagnb9y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="mzck7hwnn wm-shadow"/><path class="rnlxe_b0i wm-shadow"/><path class="b9fflfb2p"/><path class="ozfagnb9y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:megaphone" /></template>
