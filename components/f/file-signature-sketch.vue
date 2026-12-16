<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/t/tk-3lxw9a.css';
import '../../css/t/tkhgejb7k.css';
import '../../css/k/kaagb7bxf.css';
import '../../css/j/jz775qb-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="tk-3lxw9a"/><path class="tkhgejb7k wm-a"/><path class="kaagb7bxf wm-k"/><path class="jz775qb-c wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-signature-sketch" /></template>
