<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p5y5albxw.css';
import '../../css/i/iz61yqbjn.css';
import '../../css/o/onz47gbjd.css';
import '../../css/b/bihmkibog.css';
import '../../css/v/v5p160bkm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p5y5albxw"/><path class="iz61yqbjn wm-k"/><path class="onz47gbjd wm-s"/><path class="bihmkibog wm-k"/><path class="v5p160bkm wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-pen-sketch" /></template>
