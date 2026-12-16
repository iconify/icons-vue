<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bf2rdacsp.css';
import '../../css/z/zz-w2pxls.css';
import '../../css/d/df966acmv.css';
import '../../css/v/v8ujd-b0z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bf2rdacsp wm-k"/><path class="wm-a zz-w2pxls"/><path class="df966acmv wm-a"/><path class="v8ujd-b0z wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:citrus" /></template>
