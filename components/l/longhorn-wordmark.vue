<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i6elqxbeo.css';
import '../../css/d/dgvvzxb_e.css';
import '../../css/g/g8-sq555y.css';
import '../../css/d/dnlxh_tts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="i6elqxbeo"/><path class="dgvvzxb_e"/><path class="g8-sq555y"/><path class="dnlxh_tts"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:longhorn-wordmark" /></template>
